### For Loop Example 1

```bash
export CUDA_VISIBLE_DEVICES=0

INDEX=0

# Full 05 (all targets)
TARGETS=("miniImageNet_test" "CropDisease" "EuroSAT" "ChestX")
for SPLIT in "05" "80"; do
  for TARGET in ${TARGETS[@]}; do
    GPU=$((INDEX % 4))
    echo $GPU $INDEX $TARGET $SPLIT
    tmux new-session -d -s "f$(printf "%02d" $INDEX)" "CUDA_VISIBLE_DEVICES=$GPU TARGET=$TARGET SPLIT=$SPLIT source ft_full.sh"
    INDEX=$((INDEX + 1))
  done
done

# Full ISIC (all splits)
SPLITS=("05" "10" "20" "40" "80")
for SPLIT in ${SPLITS[@]}; do
  TARGET=ISIC
  GPU=$((INDEX % 4))
  echo $GPU $INDEX $TARGET $SPLIT
    tmux new-session -d -s "f$(printf "%02d" $INDEX)" "CUDA_VISIBLE_DEVICES=$GPU TARGET=$TARGET SPLIT=$SPLIT source ft_full.sh"
  INDEX=$((INDEX + 1))
done
```

### For Loop Examples 2

```bash
export CUDA_VISIBLE_DEVICES=$((INDEX % 4))

TARGETS=( "CropDisease" "ISIC" "places" "cub" "EuroSAT" "cars" "ChestX" "plantae")
BACKBONE="resnet18"
SOURCE="ImageNet"

SELECTED=( ${TARGETS[INDEX % 4 * 2]} ${TARGETS[INDEX % 4 * 2 + 1]})
for TARGET in ${SELECTED[@]}; do
  if [ $((INDEX / 4)) -eq 0 ]; then
    python ./pretrain_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --tag "re1000" ##########################
    python ./finetune_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --tag "re1000" --n_shot 1
    python ./finetune_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --tag "re1000" --n_shot 5
    ho "[P${INDEX}] ImageNet Re1000 SimCLR SSL $TARGET"
    python ./pretrain_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --gamma 0.875 --tag "re1000_gamma78" ##########################
    python ./finetune_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --gamma 0.875 --tag "re1000_gamma78" --n_shot 1
    python ./finetune_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "simclr" --gamma 0.875 --tag "re1000_gamma78" --n_shot 5
    ho "[P${INDEX}] ImageNet Re1000 SimCLR MSL $TARGET"
  fi
  if [ $((INDEX / 4)) -eq 1 ]; then
    python ./pretrain_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --tag "re1000" ##########################
    python ./finetune_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --tag "re1000" --n_shot 1
    python ./finetune_new.py --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --tag "re1000" --n_shot 5
    ho "[P${INDEX}] ImageNet Re1000 BYOL SSL $TARGET"
    python ./pretrain_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --gamma 0.875 --tag "re1000_gamma78" ##########################
    python ./finetune_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --gamma 0.875 --tag "re1000_gamma78" --n_shot 1
    python ./finetune_new.py --ls --ut --source_dataset $SOURCE --target_dataset $TARGET --backbone $BACKBONE --epochs 2000 --scheduler RepeatedMultiStepLR --model "byol" --gamma 0.875 --tag "re1000_gamma78" --n_shot 5
    ho "[P${INDEX}] ImageNet Re1000 BYOL MSL $TARGET"
  fi
done
```
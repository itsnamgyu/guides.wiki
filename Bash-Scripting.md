### For Loop Example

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
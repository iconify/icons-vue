<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/m/mmg80obje.css';
import '../../css/h/h3fe97ber.css';
import '../../css/l/lun3tmvkx.css';
import '../../css/k/k2o7mkbwh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="mmg80obje"/><path class="h3fe97ber"/><path class="lun3tmvkx"/><path class="k2o7mkbwh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:palm-tree-duotone" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/l/lbz2kubqv.css';
import '../../css/s/s2ufwbcuc.css';
import '../../css/h/hf5_0bczj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="lbz2kubqv"/><path class="s2ufwbcuc"/></g><path class="hf5_0bczj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-scale-contrast" /></template>

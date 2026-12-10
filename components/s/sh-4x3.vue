<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tk6pn2brg.css';
import '../../css/z/zi88q4eyp.css';
import '../../css/x/x4nm_rb1p.css';
import '../../css/j/jki8_bcao.css';
import '../../css/e/eb61o5kly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="tk6pn2brg"/><path class="zi88q4eyp"/><path class="x4nm_rb1p"/><path class="jki8_bcao"/><path class="eb61o5kly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:sh-4x3" /></template>

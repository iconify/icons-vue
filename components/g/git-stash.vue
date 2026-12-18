<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/j15wkkbtj.css';
import '../../css/u/u8u2oywgs.css';
import '../../css/z/zbuci3brz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j15wkkbtj"/><rect class="u8u2oywgs"/><rect class="zbuci3brz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:git-stash" /></template>

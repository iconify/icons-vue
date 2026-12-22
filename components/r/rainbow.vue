<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/kcw7cj2qj.css';
import '../../css/q/qn61oc0af.css';
import '../../css/d/d562hm7bk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="kcw7cj2qj"/><path class="qn61oc0af"/><path class="d562hm7bk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:rainbow" /></template>

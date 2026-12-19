<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hia6njbkj.css';
import '../../css/a/af3vpsbuk.css';
import '../../css/g/g11fpbcpl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hia6njbkj"/><path class="af3vpsbuk"/><path class="g11fpbcpl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:logout-outline" /></template>

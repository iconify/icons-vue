<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dx2tnnbld.css';
import '../../css/t/t0xlz7zgs.css';
import '../../css/x/xbl9q9bgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dx2tnnbld"/><path class="t0xlz7zgs"/><path class="xbl9q9bgm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:mail-setting-01" /></template>

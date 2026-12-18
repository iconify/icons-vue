<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/w/wroxl0bch.css';
import '../../css/x/xue88rbpl.css';
import '../../css/m/mlmp5cb5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="wroxl0bch"/><path class="xue88rbpl"/></g><path class="mlmp5cb5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:reddit-new-contrast" /></template>

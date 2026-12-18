<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4s3dlzse.css';
import '../../css/b/b0b7c8bch.css';
import '../../css/g/g6voyjq6t.css';
import '../../css/m/m0bu2gb4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4s3dlzse"/><path class="b0b7c8bch"/><path class="g6voyjq6t"/><line x1="12.25" x2="12.25" y1="5.75" y2="12.5"/><path class="m0bu2gb4d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:repo-clone" /></template>

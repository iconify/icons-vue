<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zro_j6boq.css';
import '../../css/z/zjkk-dbnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zro_j6boq"/><path class="zjkk-dbnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:piechart-01-solid" /></template>

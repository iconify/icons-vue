<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w7d4nac2h.css';
import '../../css/z/zro_j6boq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w7d4nac2h"/><path class="zro_j6boq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:piechart-01-duo-solid" /></template>

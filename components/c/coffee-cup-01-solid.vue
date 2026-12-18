<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ig-81m7il.css';
import '../../css/o/oalnwybzg.css';
import '../../css/r/rosx8juuy.css';
import '../../css/u/u5jmkobyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ig-81m7il"/><path class="oalnwybzg"/><path class="rosx8juuy"/><path clip-rule="evenodd" class="u5jmkobyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:coffee-cup-01-solid" /></template>

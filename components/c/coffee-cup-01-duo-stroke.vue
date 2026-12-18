<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aq3fixbww.css';
import '../../css/k/ky7hjb8wt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aq3fixbww"/><path class="ky7hjb8wt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:coffee-cup-01-duo-stroke" /></template>

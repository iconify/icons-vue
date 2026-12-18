<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ku3hctbql.css';
import '../../css/u/u0_wx6brx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ku3hctbql"/><path class="u0_wx6brx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:car-front-view-contrast" /></template>

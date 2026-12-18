<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y90l3ubmy.css';
import '../../css/u/u4hx5fbol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y90l3ubmy"/><path class="u4hx5fbol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-check-duo-solid" /></template>

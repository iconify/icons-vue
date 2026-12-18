<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v5n19acaz.css';
import '../../css/m/m_a-rrwii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v5n19acaz"/><path class="m_a-rrwii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:at-mark-duo-stroke" /></template>

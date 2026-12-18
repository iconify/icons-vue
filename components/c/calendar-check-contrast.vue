<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpjm9acot.css';
import '../../css/u/usizjzl4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpjm9acot"/><path class="usizjzl4d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-check-contrast" /></template>

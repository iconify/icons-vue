<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpjm9acot.css';
import '../../css/m/mjfj2z-lt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpjm9acot"/><path class="mjfj2z-lt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-contrast" /></template>

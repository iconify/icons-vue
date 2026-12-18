<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oe8acyvli.css';
import '../../css/j/jwsq_7b9l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oe8acyvli"/><path class="jwsq_7b9l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ball-football-duo-solid" /></template>

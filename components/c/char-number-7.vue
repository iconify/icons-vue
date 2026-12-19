<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fnp1-pydu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fnp1-pydu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-7" /></template>

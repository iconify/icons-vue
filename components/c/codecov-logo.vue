<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/or6ydib5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="or6ydib5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codecov-logo" /></template>

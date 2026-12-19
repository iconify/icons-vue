<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uoc124buc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uoc124buc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:letter-spacing-2" /></template>

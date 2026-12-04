<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tg2wxu78i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tg2wxu78i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:ocado" /></template>

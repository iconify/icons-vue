<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wyhdjcbuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wyhdjcbuk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:volume-4-filled" /></template>

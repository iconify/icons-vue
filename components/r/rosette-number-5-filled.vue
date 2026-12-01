<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w_6kdj7xn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w_6kdj7xn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-5-filled" /></template>

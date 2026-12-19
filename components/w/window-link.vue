<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mg1znrc7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mg1znrc7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-link" /></template>

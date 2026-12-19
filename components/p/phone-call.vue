<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cj7wjh3ry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cj7wjh3ry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-call" /></template>

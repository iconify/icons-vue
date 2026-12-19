<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1ynn1beb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1ynn1beb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-7" /></template>

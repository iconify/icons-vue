<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nulmrwp5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nulmrwp5i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-9" /></template>

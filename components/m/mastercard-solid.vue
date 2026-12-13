<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ch49_4zgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ch49_4zgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mastercard-solid" /></template>

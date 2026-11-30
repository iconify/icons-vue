<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-uu8-brr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-uu8-brr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:php-logo" /></template>

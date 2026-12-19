<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asabk0eri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asabk0eri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-minus" /></template>

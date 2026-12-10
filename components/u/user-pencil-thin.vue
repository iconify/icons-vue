<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-6cpyilk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="n-6cpyilk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-pencil-thin" /></template>

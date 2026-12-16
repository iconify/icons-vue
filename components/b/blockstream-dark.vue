<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sggzfb1qo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":209,"height":209};
const content = `<path class="sggzfb1qo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:blockstream-dark" /></template>

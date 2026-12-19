<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-04z791u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-04z791u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-radio" /></template>

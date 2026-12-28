<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gu4an5iqz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gu4an5iqz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:person-swimming" /></template>

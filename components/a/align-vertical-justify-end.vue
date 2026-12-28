<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gbib12-jk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gbib12-jk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-vertical-justify-end" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sw3i5xwlh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sw3i5xwlh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:terraform-solid" /></template>

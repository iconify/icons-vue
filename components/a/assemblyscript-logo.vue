<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_8w5rbrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a_8w5rbrr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:assemblyscript-logo" /></template>

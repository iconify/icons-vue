<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-7dmnbqx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-7dmnbqx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shieldsio-logo" /></template>

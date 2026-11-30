<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nord2e6eb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nord2e6eb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zend-logo-filled" /></template>

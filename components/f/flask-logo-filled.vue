<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdzig8btx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdzig8btx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flask-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hqkg_6btq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hqkg_6btq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:barcode" /></template>

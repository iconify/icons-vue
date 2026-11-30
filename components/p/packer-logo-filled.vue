<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gsgzkob7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gsgzkob7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:packer-logo-filled" /></template>

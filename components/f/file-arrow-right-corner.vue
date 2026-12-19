<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/alvdkct7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alvdkct7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-right-corner" /></template>

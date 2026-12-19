<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrizqdbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrizqdbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:usb-drive-cloud" /></template>

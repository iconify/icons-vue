<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpn1rn1qx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bpn1rn1qx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:quote-up-circle-bold" /></template>

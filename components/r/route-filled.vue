<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-9mw3zvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-9mw3zvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:route-filled" /></template>

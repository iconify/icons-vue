<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zfpe-xr-p.css';
import '../../css/j/jpq709bzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zfpe-xr-p"/><path class="jpq709bzp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:shield-arrow-right-enter-filled" /></template>

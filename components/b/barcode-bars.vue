<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rbdp4pbvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rbdp4pbvr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:barcode-bars" /></template>

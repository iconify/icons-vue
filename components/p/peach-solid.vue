<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ytq_hkbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ytq_hkbhs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:peach-solid" /></template>

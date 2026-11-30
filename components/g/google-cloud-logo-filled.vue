<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yihqy5nep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yihqy5nep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-cloud-logo-filled" /></template>

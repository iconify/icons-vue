<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luu_edc8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luu_edc8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signature" /></template>

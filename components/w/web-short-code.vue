<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/esb_gob2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="esb_gob2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:web-short-code" /></template>

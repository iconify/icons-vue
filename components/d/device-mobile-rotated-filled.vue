<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8c0zcb3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8c0zcb3a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-mobile-rotated-filled" /></template>

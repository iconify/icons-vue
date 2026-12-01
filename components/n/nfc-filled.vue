<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trsriubsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="trsriubsa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:nfc-filled" /></template>

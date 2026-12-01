<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfcennbtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfcennbtx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-look-up-filled" /></template>

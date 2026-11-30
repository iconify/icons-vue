<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_fl7p6df.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_fl7p6df"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clion-logo-filled" /></template>

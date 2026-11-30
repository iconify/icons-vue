<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p88g08c1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p88g08c1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shieldsio-logo-filled" /></template>

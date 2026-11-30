<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkpg6ccqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkpg6ccqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:udemy-logo-filled" /></template>

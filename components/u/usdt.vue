<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvpuvrb8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lvpuvrb8r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token:usdt" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uitv1cbva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uitv1cbva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:proxmox-logo" /></template>

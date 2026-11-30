<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vm_nd9b8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vm_nd9b8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rancher-logo" /></template>

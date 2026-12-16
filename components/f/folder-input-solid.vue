<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/ms_uuhb4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ms_uuhb4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-input-solid" /></template>

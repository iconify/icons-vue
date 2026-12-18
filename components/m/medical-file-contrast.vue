<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdu38qfnx.css';
import '../../css/v/vxgsi3o8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdu38qfnx"/><path class="vxgsi3o8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-file-contrast" /></template>

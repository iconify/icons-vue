<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/icpm_qbkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="icpm_qbkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-smile-dizzy-filled" /></template>

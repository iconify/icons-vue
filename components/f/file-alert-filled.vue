<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nk9khmbaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nk9khmbaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-alert-filled" /></template>

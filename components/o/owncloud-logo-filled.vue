<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo8x5g_nw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lo8x5g_nw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:owncloud-logo-filled" /></template>

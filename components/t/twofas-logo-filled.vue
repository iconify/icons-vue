<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mofb0jb0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mofb0jb0r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:twofas-logo-filled" /></template>

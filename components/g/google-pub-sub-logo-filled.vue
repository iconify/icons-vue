<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/twldcl8gl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="twldcl8gl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-pub-sub-logo-filled" /></template>

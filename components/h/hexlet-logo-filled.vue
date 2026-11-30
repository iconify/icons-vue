<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2awlcb9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2awlcb9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hexlet-logo-filled" /></template>

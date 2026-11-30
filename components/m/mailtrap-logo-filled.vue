<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uu9udgg1c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uu9udgg1c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mailtrap-logo-filled" /></template>

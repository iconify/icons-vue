<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/empxf0ahv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="empxf0ahv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zx-logo-filled" /></template>

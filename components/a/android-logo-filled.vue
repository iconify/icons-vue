<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ise4et1en.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ise4et1en"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:android-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bv-fxlbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bv-fxlbnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:angular-logo-filled" /></template>

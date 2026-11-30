<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v18h_ubfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v18h_ubfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openid-logo" /></template>

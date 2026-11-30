<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncm__ebdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ncm__ebdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:reka-ui-logo-filled" /></template>

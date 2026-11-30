<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xtxlcmskv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xtxlcmskv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:prek-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vggx3gb4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vggx3gb4o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webcomponentsorg-logo-filled" /></template>

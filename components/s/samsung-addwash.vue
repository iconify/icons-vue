<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl76-ybff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl76-ybff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:samsung-addwash" /></template>

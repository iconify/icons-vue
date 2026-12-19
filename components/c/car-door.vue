<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ahbe9zb_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ahbe9zb_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:car-door" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fpwrfcz-k.css';
import '../../css/s/sajopdbbd.css';
import '../../css/c/c5iyckfjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fpwrfcz-k"/><path class="sajopdbbd"/><path class="c5iyckfjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:x-com-duo-solid" /></template>

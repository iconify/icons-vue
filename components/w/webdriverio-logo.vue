<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lga4ogs7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lga4ogs7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webdriverio-logo" /></template>

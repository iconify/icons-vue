<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv87nmb-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sv87nmb-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-left" /></template>

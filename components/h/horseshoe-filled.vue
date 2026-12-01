<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qz_am9zak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qz_am9zak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:horseshoe-filled" /></template>

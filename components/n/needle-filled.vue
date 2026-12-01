<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pksj14bpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pksj14bpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:needle-filled" /></template>

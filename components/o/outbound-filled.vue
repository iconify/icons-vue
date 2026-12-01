<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g2w_85_9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g2w_85_9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:outbound-filled" /></template>

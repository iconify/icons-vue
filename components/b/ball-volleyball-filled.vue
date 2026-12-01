<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rl8oa_dwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rl8oa_dwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ball-volleyball-filled" /></template>

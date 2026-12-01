<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eh5h69bgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eh5h69bgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:browser-filled" /></template>

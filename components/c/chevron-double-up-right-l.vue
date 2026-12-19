<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xiyp-kb6s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xiyp-kb6s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-up-right-l" /></template>

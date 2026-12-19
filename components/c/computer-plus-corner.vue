<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/btracxbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="btracxbrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-plus-corner" /></template>

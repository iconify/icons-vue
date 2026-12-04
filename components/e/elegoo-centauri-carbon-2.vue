<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ujp9rkloq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ujp9rkloq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-centauri-carbon-2" /></template>

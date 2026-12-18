<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rdbu4vbbq.css';
import '../../css/g/ge-2pc_zv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rdbu4vbbq"/><path class="ge-2pc_zv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:gift-duo-stroke" /></template>

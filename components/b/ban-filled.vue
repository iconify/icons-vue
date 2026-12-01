<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzil3mbjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzil3mbjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ban-filled" /></template>

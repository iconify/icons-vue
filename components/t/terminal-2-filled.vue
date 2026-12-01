<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/prcpvm0vf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="prcpvm0vf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:terminal-2-filled" /></template>

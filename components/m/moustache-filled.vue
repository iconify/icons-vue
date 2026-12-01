<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffx0rwbhy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ffx0rwbhy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moustache-filled" /></template>

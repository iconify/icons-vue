<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gg6_zfbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gg6_zfbdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:reply-all" /></template>

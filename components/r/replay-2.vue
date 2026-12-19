<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bg3cs-njy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bg3cs-njy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:replay-2" /></template>

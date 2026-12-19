<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i05fr3bcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i05fr3bcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-chevron-up-right" /></template>

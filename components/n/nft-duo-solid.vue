<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/juaejabdt.css';
import '../../css/x/x3yk0tb9f.css';
import '../../css/r/r0lclwt8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="juaejabdt"/><path class="x3yk0tb9f"/><path class="r0lclwt8z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:nft-duo-solid" /></template>

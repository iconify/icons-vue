<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1ss_fa5h.css';
import '../../css/a/a7mm9ybfi.css';
import '../../css/r/rc58p2rzx.css';
import '../../css/l/lmul2izml.css';
import '../../css/v/vy_17rynw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<linearGradient id="SVGmca2zdfq" x1="1" x2="0" y2="1" gradientTransform="matrix(428.07954 0 0 511.99995 41.96 0)" gradientUnits="userSpaceOnUse"><stop offset="0" class="v1ss_fa5h"/><stop offset=".55" class="a7mm9ybfi"/><stop offset="1" class="rc58p2rzx"/></linearGradient><path fill="url(#SVGmca2zdfq)" class="lmul2izml"/><path class="vy_17rynw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mausbot" /></template>

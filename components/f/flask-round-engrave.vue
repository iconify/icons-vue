<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gyaa5abee.css';
import '../../css/x/xz7e_sbnt.css';
import '../../css/g/g3u0o6b0i.css';
import '../../css/s/sdswpzb7r.css';
import '../../css/f/f6qq51jnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gyaa5abee wm-k"/><path class="wm-a xz7e_sbnt"/><path class="g3u0o6b0i wm-shadow"/><path class="sdswpzb7r wm-k"/><path class="f6qq51jnz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:flask-round-engrave" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/a/a-n3ew6zo.css';
import '../../css/g/gf0gkeb2j.css';
import '../../css/c/cf3uzcrzx.css';
import '../../css/f/fnqqe5b5e.css';
import '../../css/o/oavb46-pc.css';
import '../../css/v/vo6utbmks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="a-n3ew6zo wm-deco"/><path class="gf0gkeb2j wm-deco"/><path class="cf3uzcrzx wm-deco"/><path class="fnqqe5b5e wm-k"/><path class="oavb46-pc wm-a"/><path class="vo6utbmks wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trash-x-blueprint" /></template>

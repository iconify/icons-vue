<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j1hlz_4ng.css';
import '../../css/g/gzt2fym2j.css';
import '../../css/p/pzzvdv3nt.css';
import '../../css/s/ssbemsxmg.css';
import '../../css/t/t-4qeipvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j1hlz_4ng wm-a"/><path class="gzt2fym2j wm-k"/><path class="pzzvdv3nt wm-k"/><path class="ssbemsxmg wm-a"/><path class="t-4qeipvq wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:thandai" /></template>
